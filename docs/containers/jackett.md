---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag264" onclick="CopyToClipboard('tag264');return false;" class="tag-decoration">release</div><div id="tag17813" onclick="CopyToClipboard('tag17813');return false;" class="tag-decoration">release-d031d79</div><div id="tag17263" onclick="CopyToClipboard('tag17263');return false;" class="tag-decoration">release-0.25.143</div><div id="tag9506" onclick="CopyToClipboard('tag9506');return false;" class="tag-decoration">release-v0</div><div id="tag7688" onclick="CopyToClipboard('tag7688');return false;" class="tag-decoration">release-v0.25</div><div id="tag1825" onclick="CopyToClipboard('tag1825');return false;" class="tag-decoration">release-v0.25.143</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/d031d7942e87f2a7403fbfc1fd9c589383ca22b2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49014215448" target="_blank">2026-12-12 19:08:02</a></td></tr>
<tr><td><div id="tag3658" onclick="CopyToClipboard('tag3658');return false;" class="tag-decoration">testing</div><div id="tag8689" onclick="CopyToClipboard('tag8689');return false;" class="tag-decoration">testing-14dd390</div><div id="tag16753" onclick="CopyToClipboard('tag16753');return false;" class="tag-decoration">testing-0.25.143</div><div id="tag6328" onclick="CopyToClipboard('tag6328');return false;" class="tag-decoration">testing-v0</div><div id="tag18865" onclick="CopyToClipboard('tag18865');return false;" class="tag-decoration">testing-v0.25</div><div id="tag18539" onclick="CopyToClipboard('tag18539');return false;" class="tag-decoration">testing-v0.25.143</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/14dd3904036dad2cba5be136a40b31ad83e81d6e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/49014207849" target="_blank">2026-12-12 19:07:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
