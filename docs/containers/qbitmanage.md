---
hide:
  - toc
title: hotio/qbitmanage
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/qbitmanage){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/StuffAnThings/qbit_manage){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag21974" onclick="CopyToClipboard('tag21974');return false;" class="tag-decoration">nightly</div><div id="tag5483" onclick="CopyToClipboard('tag5483');return false;" class="tag-decoration">nightly-d91319c</div><div id="tag10813" onclick="CopyToClipboard('tag10813');return false;" class="tag-decoration">nightly-fa2ba116f88b3fec85a0bf62cfd9300f0c899814</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/qbitmanage/commit/d91319ce325bee1595f28b2f8dbd6d78f577abab" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/51921157219" target="_blank">2026-12-26 08:21:49</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag28863" onclick="CopyToClipboard('tag28863');return false;" class="tag-decoration">release</div><div id="tag16081" onclick="CopyToClipboard('tag16081');return false;" class="tag-decoration">release-31622ba</div><div id="tag20865" onclick="CopyToClipboard('tag20865');return false;" class="tag-decoration">release-5.0.0</div><div id="tag22222" onclick="CopyToClipboard('tag22222');return false;" class="tag-decoration">release-v5</div><div id="tag9678" onclick="CopyToClipboard('tag9678');return false;" class="tag-decoration">release-v5.0</div><div id="tag16825" onclick="CopyToClipboard('tag16825');return false;" class="tag-decoration">release-v5.0.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/qbitmanage/commit/31622ba697be3262558637d3d3d814daa39e4c49" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/qbitmanage/actions/runs/51921159824" target="_blank">2026-12-26 08:21:50</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="qbitmanage" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/qbitmanage
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      qbitmanage:
        container_name: qbitmanage
        image: ghcr.io/hotio/qbitmanage
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
